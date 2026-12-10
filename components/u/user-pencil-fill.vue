<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lnfqfbb-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="lnfqfbb-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-pencil-fill" /></template>
