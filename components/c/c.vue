<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ox8uisbsn.css';
import '../../css/k/kjmu-8fco.css';
import '../../css/e/ekgdajb4i.css';
import '../../css/g/gyabhcxbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ox8uisbsn"/><path class="kjmu-8fco"/><path class="ekgdajb4i"/><path class="gyabhcxbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:c" /></template>
