<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/owm-5kbqb.css';
import '../../css/u/upzbjybga.css';
import '../../css/e/efhxtem6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="owm-5kbqb"/><path class="upzbjybga"/><path class="efhxtem6m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:peertube-light" /></template>
