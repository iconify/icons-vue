<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ogko4ybpn.css';
import '../../css/c/cafarnbck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ogko4ybpn"/><path class="cafarnbck"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:gunkly-light" /></template>
