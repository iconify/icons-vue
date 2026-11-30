<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj4416b8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj4416b8e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:backbone-logo" /></template>
