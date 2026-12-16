<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/alq__slfg.css';
import '../../css/z/zakeu2vym.css';
import '../../css/m/m5hjht4jt.css';
import '../../css/a/asphwnisg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="alq__slfg wm-k"/><path class="wm-k zakeu2vym"/><path class="m5hjht4jt wm-k"/><path class="asphwnisg wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:calendar-fold" /></template>
