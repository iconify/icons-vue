<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwy0ezbul.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwy0ezbul"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hourglass" /></template>
