<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x2-2_acpc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x2-2_acpc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:laravel-horizon-logo-filled" /></template>
