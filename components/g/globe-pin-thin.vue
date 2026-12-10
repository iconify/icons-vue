<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_odad2gq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="o_odad2gq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-pin-thin" /></template>
