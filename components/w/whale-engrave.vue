<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fkibp-bbl.css';
import '../../css/w/w3tmz5bix.css';
import '../../css/o/o3fzm56gm.css';
import '../../css/y/y22drkbnl.css';
import '../../css/o/o4_x6ebwp.css';
import '../../css/t/tdqx9ubjv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fkibp-bbl wm-k"/><path class="w3tmz5bix wm-s"/><path class="o3fzm56gm wm-shadow"/><path class="wm-k y22drkbnl"/><path class="o4_x6ebwp wm-a"/><path class="tdqx9ubjv wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:whale-engrave" /></template>
