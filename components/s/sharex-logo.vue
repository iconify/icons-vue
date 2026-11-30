<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ldqlf2-mb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldqlf2-mb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sharex-logo" /></template>
