<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jmbk0sygw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jmbk0sygw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:typo3-logo-filled" /></template>
