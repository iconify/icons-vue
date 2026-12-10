<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a_d3evbxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="a_d3evbxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:drumsticks-duotone" /></template>
