<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awmv_tcjp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awmv_tcjp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bazel-logo" /></template>
