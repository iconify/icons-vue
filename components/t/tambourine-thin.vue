<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/orlwl8-au.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="orlwl8-au"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:tambourine-thin" /></template>
