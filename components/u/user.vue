<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fal8qdbcz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fal8qdbcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user" /></template>
