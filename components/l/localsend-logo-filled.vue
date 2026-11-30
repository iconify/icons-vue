<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b_05v5idz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b_05v5idz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:localsend-logo-filled" /></template>
