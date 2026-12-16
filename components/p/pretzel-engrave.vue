<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jket-ldql.css';
import '../../css/m/m46noxbdu.css';
import '../../css/c/c4nkuebiu.css';
import '../../css/t/txps97bxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jket-ldql"/><path class="m46noxbdu wm-shadow"/><path class="c4nkuebiu"/><path class="txps97bxr wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:pretzel-engrave" /></template>
