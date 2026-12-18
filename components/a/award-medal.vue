<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vg9kkxd4d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vg9kkxd4d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:award-medal" /></template>
