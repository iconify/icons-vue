<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n_77edd_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="n_77edd_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-europe-bold" /></template>
