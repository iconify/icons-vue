<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afh4y8qpn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="afh4y8qpn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-simple-clock-fill" /></template>
