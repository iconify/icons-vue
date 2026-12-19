<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vpij8fbac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vpij8fbac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:policy-group" /></template>
