<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s7pxoz_8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s7pxoz_8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-folded-lightning" /></template>
