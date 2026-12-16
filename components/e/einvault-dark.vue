<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uw59hvw7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="uw59hvw7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:einvault-dark" /></template>
