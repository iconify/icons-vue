<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aq5e1qq8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="aq5e1qq8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-slash-fill" /></template>
