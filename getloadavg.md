# getloadavg

### function declarations
```C#
namespace RL.Gnu
{
    class libc
    {
        int getloadavg(out double[] loadavg, int nelem = 3);
        void GetLoadAverages(out double last1Minute);
        void GetLoadAverages(out double last1Minute, out double last5Minutes);
        void GetLoadAverages(out double last1Minute, out double last5Minutes, out double last15Minutes);
        double[] GetLoadAverages(int nelem = 3);
    }
}
```