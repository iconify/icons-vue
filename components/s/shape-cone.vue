<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bdneufbil.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bdneufbil"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-cone" /></template>
