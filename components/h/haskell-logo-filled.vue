<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vn_6i3k5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vn_6i3k5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:haskell-logo-filled" /></template>
