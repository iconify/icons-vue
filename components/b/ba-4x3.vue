<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gsrbknb0y.css';
import '../../css/b/bip3awd8k.css';
import '../../css/d/dn05cfbim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="gsrbknb0y"/><path class="bip3awd8k"/><path class="dn05cfbim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ba-4x3" /></template>
