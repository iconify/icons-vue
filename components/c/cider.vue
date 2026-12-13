<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/thictv51m.css';
import '../../css/l/lweiywb4e.css';
import '../../css/i/if9ytvyof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":380,"height":380};
const content = `<circle class="thictv51m"/><circle class="lweiywb4e"/><path class="if9ytvyof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:cider" /></template>
