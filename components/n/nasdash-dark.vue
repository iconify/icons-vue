<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ck9n_0vnm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ck9n_0vnm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:nasdash-dark" /></template>
