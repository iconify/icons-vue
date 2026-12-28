<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tcwpesbdp.css';
import '../../css/l/lo_ze6xrk.css';
import '../../css/g/g7zpl6y8j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="tcwpesbdp"/><path class="lo_ze6xrk"/><path class="g7zpl6y8j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:bf-1x1" /></template>
