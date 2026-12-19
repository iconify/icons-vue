<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/ginhu6yeq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ginhu6yeq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gear-7" /></template>
