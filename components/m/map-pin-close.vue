<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q6nklnh4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q6nklnh4f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-close" /></template>
