<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lwluj-bis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="lwluj-bis"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sitewatcher-dark" /></template>
