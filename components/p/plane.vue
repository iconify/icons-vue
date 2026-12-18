<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xi3qttt0g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xi3qttt0g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:plane" /></template>
