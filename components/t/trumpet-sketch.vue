<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/icmk_bc5x.css';
import '../../css/r/rql8wyb0r.css';
import '../../css/d/d88p1kgfk.css';
import '../../css/p/plnj_8bqj.css';
import '../../css/t/tt3qh4bvf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="icmk_bc5x"/><path class="rql8wyb0r wm-k"/><path class="d88p1kgfk wm-a"/><path class="plnj_8bqj wm-k"/><path class="tt3qh4bvf wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:trumpet-sketch" /></template>
