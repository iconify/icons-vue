<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nqk_9uwdv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nqk_9uwdv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:django-logo" /></template>
