<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pqeizzbud.css';
import '../../css/d/d6sau6wfc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pqeizzbud"/><path class="d6sau6wfc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:shield-house-filled" /></template>
