<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/lzay7cbxk.css';
import '../../css/g/gs35kuler.css';
import '../../css/a/aw1fk0bal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="lzay7cbxk wm-k"/><path class="gs35kuler wm-k"/><path class="aw1fk0bal wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hockey-sketch" /></template>
