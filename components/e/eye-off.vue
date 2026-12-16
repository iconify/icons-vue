<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a9f7d1p1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a9f7d1p1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:eye-off" /></template>
