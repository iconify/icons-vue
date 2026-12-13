<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qx7fx5ymf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="qx7fx5ymf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-curation-dark" /></template>
