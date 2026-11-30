<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1ida19wo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n1ida19wo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:replicate-logo" /></template>
