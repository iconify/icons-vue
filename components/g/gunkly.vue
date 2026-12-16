<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jb1cobc2c.css';
import '../../css/m/m7m5_dncg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="jb1cobc2c"/><path class="m7m5_dncg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:gunkly" /></template>
