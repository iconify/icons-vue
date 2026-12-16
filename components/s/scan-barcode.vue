<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/s/sge0bhsbh.css';
import '../../css/l/lo5jb7bkp.css';
import '../../css/x/xsuqx7b4e.css';
import '../../css/h/h68sv62hz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="sge0bhsbh"/><path class="lo5jb7bkp wm-k"/><path class="wm-a xsuqx7b4e"/><path class="h68sv62hz wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:scan-barcode" /></template>
