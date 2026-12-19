<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uispgoyzx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uispgoyzx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:archive-open" /></template>
