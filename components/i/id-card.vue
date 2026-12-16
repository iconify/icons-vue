<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/o/ok2g69b1z.css';
import '../../css/l/l71j435fl.css';
import '../../css/r/rtl5ibcbd.css';
import '../../css/s/sm-zzqouf.css';
import '../../css/v/v0wlkyb7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="ok2g69b1z"/><path class="l71j435fl"/><path class="rtl5ibcbd wm-shine"/><path class="sm-zzqouf wm-k"/><path class="v0wlkyb7l wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:id-card" /></template>
