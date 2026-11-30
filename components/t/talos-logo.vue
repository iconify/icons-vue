<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z-k79xsem.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z-k79xsem"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:talos-logo" /></template>
