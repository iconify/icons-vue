<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vuy2-ebkv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vuy2-ebkv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-netbeans-ide-logo" /></template>
