<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/mo9korbtk.css';
import '../../css/j/jilf5bcsu.css';
import '../../css/a/a-ql_acoa.css';
import '../../css/m/mh1in6beb.css';
import '../../css/b/b-y6g8l1u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="mo9korbtk"/><path class="jilf5bcsu wm-k"/><path class="a-ql_acoa wm-s"/><path class="mh1in6beb wm-k"/><path class="b-y6g8l1u wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:user-round-check-sketch" /></template>
