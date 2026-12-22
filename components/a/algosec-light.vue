<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cyjbub-_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="cyjbub-_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:algosec-light" /></template>
