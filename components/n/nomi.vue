<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sajrplb-y.css';
import '../../css/p/phte4nbix.css';
import '../../css/s/suz_rvesx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="sajrplb-y"/><path class="phte4nbix"/><path class="suz_rvesx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:nomi" /></template>
