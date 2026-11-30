<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ha_houb5u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ha_houb5u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:convex-logo" /></template>
