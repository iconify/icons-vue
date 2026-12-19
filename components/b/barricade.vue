<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rr0srac7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rr0srac7f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:barricade" /></template>
