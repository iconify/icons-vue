<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v81gqjbxb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v81gqjbxb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:tide-falling-solid" /></template>
