<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vm1097bkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vm1097bkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cachyos-logo" /></template>
