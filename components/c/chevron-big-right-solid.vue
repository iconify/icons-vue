<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zdwfls80n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zdwfls80n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-right-solid" /></template>
