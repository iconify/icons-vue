<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wtk350vmc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wtk350vmc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:keploy-logo" /></template>
