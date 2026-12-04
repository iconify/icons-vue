<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wu5nfkfpe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":186,"height":174};
const content = `<path class="wu5nfkfpe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:retain-light" /></template>
