<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d94jg8kkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d94jg8kkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sharex-logo-filled" /></template>
