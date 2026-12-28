<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jwdnpritx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="jwdnpritx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:apple-carplay-dark" /></template>
