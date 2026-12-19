<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ocv9jh6hy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ocv9jh6hy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-open" /></template>
