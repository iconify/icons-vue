<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ots-o6fqn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ots-o6fqn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-right-solid" /></template>
