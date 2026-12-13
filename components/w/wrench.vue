<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uqo3rtzpw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uqo3rtzpw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:wrench" /></template>
