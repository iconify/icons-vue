<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zt7t78b1l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zt7t78b1l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-check" /></template>
