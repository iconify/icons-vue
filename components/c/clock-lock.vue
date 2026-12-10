<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pxxs_x56n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pxxs_x56n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-lock" /></template>
