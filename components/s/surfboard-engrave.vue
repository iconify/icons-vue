<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/flgivhhnf.css';
import '../../css/e/ecvkv63sv.css';
import '../../css/v/vu1ihez9i.css';
import '../../css/n/nw9gdghab.css';
import '../../css/i/i6pswlb3k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="flgivhhnf wm-k"/><path class="ecvkv63sv wm-shadow"/><path class="vu1ihez9i wm-k"/><path class="nw9gdghab wm-a"/><path class="i6pswlb3k wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:surfboard-engrave" /></template>
