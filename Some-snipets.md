https://onebitbug.me/2012/11/03/python-duplicate-pipe/
from threading import Thread
from subprocess import Popen, PIPE

class PipeDuplicater(object):
    def __init__(self, inp, bufsize=1024):
        self.inp = inp
        self.outps = []
        self.bufsize = 1024

    def copy_to(self, outp):
        self.outps.append(outp)

    def start(self):
        try:
            while True:
                block = self.inp.read(self.bufsize)
                map(lambda outp: outp.write(block), self.outps)
                if len(block) < self.bufsize:
                    return
        except Exception as e:
            print e

## TEST Code
nilout = open("/dev/null", "w+")
prog1 = Popen(["cat", "/proc/self/cmdline"], stdout=PIPE)
prog2 = Popen(["tee", "/tmp/out1.txt"], stdin=PIPE, stdout=nilout)
prog3 = Popen(["tee", "/tmp/out2.txt"], stdin=PIPE, stdout=nilout)
prog4 = Popen(["tee", "/tmp/out3.txt"], stdin=PIPE, stdout=nilout)

dupper = PipeDuplicater(prog1.stdout)
dupper.copy_to(prog2.stdin)
dupper.copy_to(prog3.stdin)
dupper.copy_to(prog4.stdin)

Thread(target=dupper.start).start()