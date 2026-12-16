<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k05agjbmg.css';
import '../../css/n/nis05pqrw.css';
import '../../css/r/rtlcii5ek.css';
import '../../css/q/q-txok-ko.css';
import '../../css/c/c02pvcjpo.css';
import '../../css/u/uuh_xu7tt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k05agjbmg wm-k"/><path class="nis05pqrw wm-a"/><path class="rtlcii5ek wm-shadow"/><path class="q-txok-ko wm-k"/><path class="c02pvcjpo wm-k"/><path class="uuh_xu7tt wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ant-engrave" /></template>
