<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9q5qhr4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y9q5qhr4x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-jsx" /></template>
