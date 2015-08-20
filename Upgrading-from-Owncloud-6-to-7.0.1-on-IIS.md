This may be useful to admins upgrading ownCloud 6 to 7 on IIS.

On windows, disable scheduled task for Owncloud if one exists. Do not delete web.config file as it requires full reconfiguration of IIS server for owncloud

Also, if data directory is still in owncloud path, add the following to web.config file which will disable access to the data dir:

    <security>
            <requestFiltering>
                <hiddenSegments>
                    <add segment="data" />
                </hiddenSegments>
                <requestLimits maxAllowedContentLength="67108864" />
            </requestFiltering>
    </security>
