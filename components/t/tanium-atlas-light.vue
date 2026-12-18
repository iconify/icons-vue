<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kar1j9bbc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="kar1j9bbc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tanium-atlas-light" /></template>
