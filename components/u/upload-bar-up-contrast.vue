<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fmwuxxb3p.css';
import '../../css/c/cguj2tt7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fmwuxxb3p"/><path class="cguj2tt7j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-bar-up-contrast" /></template>
