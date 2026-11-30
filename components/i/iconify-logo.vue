<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/em9tdnboh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="em9tdnboh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:iconify-logo" /></template>
