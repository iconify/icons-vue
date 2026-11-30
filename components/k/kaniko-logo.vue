<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/na2wl_bqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="na2wl_bqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kaniko-logo" /></template>
