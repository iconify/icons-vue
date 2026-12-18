<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s26eh4bgy.css';
import '../../css/v/vaapkwpxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s26eh4bgy"/><path class="vaapkwpxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:key-left-contrast" /></template>
