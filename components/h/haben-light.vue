<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sk1if_b4c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="sk1if_b4c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:haben-light" /></template>
