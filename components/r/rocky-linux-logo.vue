<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/la84wemhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="la84wemhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rocky-linux-logo" /></template>
