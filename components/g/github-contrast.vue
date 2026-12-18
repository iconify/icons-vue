<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p6gqiib9w.css';
import '../../css/b/bnz11jbei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="p6gqiib9w"/><path class="bnz11jbei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:github-contrast" /></template>
