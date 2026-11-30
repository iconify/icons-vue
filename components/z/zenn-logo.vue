<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b60m63b5w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b60m63b5w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zenn-logo" /></template>
