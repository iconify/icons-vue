<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v2c_5pbgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="v2c_5pbgi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-simple-pin-thin" /></template>
