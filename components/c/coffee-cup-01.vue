<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mbx8bbcdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mbx8bbcdc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:coffee-cup-01" /></template>
