<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cq2-fk3gq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cq2-fk3gq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-simple-clock" /></template>
