<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vsshokb2v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vsshokb2v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:smart-contract-solid" /></template>
