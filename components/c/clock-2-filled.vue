<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oouq292cu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oouq292cu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:clock-2-filled" /></template>
