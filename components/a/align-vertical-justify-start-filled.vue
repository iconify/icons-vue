<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wadcfvb0h.css';
import '../../css/g/g51wfcbvd.css';
import '../../css/r/rfaxk7b7c.css';
import '../../css/t/t16v8pffg.css';
import '../../css/a/a05vi56mf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wadcfvb0h"/><path class="g51wfcbvd"/><path class="rfaxk7b7c"/><path class="t16v8pffg"/><path class="a05vi56mf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-vertical-justify-start-filled" /></template>
