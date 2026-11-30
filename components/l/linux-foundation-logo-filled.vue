<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mnp0__sph.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mnp0__sph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:linux-foundation-logo-filled" /></template>
