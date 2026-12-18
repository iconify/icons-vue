<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/adm5quhcn.css';
import '../../css/s/sva1m0jvc.css';
import '../../css/c/c_qic1b0e.css';
import '../../css/x/xypw63bkv.css';
import '../../css/v/vjd6jt96g.css';
import '../../css/r/rniv4u9qv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adm5quhcn"/><path class="sva1m0jvc"/><path class="c_qic1b0e"/><path class="xypw63bkv"/><path class="vjd6jt96g"/><path class="rniv4u9qv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cube-clock" /></template>
