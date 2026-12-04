<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fl91mqm2s.css';
import '../../css/m/mvntw81aw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="fl91mqm2s"/><path class="mvntw81aw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mailcheap-light" /></template>
