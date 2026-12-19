<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pcnhk0b3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pcnhk0b3i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-arrows-brackets-horiz" /></template>
