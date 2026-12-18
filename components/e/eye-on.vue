<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a-m73rbey.css';
import '../../css/t/tbw7m38np.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a-m73rbey"/><path class="tbw7m38np"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-on" /></template>
