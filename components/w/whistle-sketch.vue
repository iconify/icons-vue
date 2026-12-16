<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c_btpcqml.css';
import '../../css/t/tp9m2bbhk.css';
import '../../css/c/cpeig5bry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c_btpcqml"/><path class="tp9m2bbhk wm-k"/><path class="cpeig5bry wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:whistle-sketch" /></template>
