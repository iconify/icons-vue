<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jwsaofb9e.css';
import '../../css/q/qy37gyb6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jwsaofb9e"/><path class="qy37gyb6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:coffee-cup-01-contrast" /></template>
