<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/afpups4tn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="afpups4tn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-up-left" /></template>
