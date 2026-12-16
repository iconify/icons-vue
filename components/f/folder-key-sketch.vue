<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/ek9zikb0i.css';
import '../../css/g/g0wiy9bin.css';
import '../../css/g/gu5o-9bln.css';
import '../../css/h/hbdkl23nn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ek9zikb0i"/><path class="g0wiy9bin wm-a"/><path class="gu5o-9bln wm-k"/><path class="hbdkl23nn wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-key-sketch" /></template>
