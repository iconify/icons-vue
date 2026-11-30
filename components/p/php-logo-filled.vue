<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwiwe9wqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwiwe9wqn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:php-logo-filled" /></template>
