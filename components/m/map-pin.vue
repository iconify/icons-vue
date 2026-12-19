<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/umqjo8bue.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="umqjo8bue"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin" /></template>
