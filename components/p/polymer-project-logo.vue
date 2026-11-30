<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ahye46bqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ahye46bqf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:polymer-project-logo" /></template>
