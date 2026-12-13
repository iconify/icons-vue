<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tdquw4ttz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tdquw4ttz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mysql-solid" /></template>
