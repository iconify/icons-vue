<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cmsoocc9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="cmsoocc9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:turborepo-dark" /></template>
