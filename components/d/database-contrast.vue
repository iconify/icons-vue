<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p2hk753ks.css';
import '../../css/j/jkqxz-cxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p2hk753ks"/><path class="jkqxz-cxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:database-contrast" /></template>
