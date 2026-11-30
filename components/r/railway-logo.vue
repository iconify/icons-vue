<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awxvx0qlx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awxvx0qlx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:railway-logo" /></template>
