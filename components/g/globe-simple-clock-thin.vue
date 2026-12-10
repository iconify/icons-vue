<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b75oc8had.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="b75oc8had"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-simple-clock-thin" /></template>
