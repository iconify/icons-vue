<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rs7it5b2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rs7it5b2x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-columns-wide" /></template>
