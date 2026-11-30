<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/chufzsp2l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="chufzsp2l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lunacy-logo-filled" /></template>
